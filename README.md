
import re, sys, argparse
from pathlib import Path

def split_transfer(text: str, header_re: re.Pattern) -> dict[str, str]:
    """Выдёргивает содержимое ```-блоков, идущих после заголовков."""
    sections, cur, buf, in_fence = {}, None, [], False
    for line in text.splitlines(keepends=True):
        if not in_fence:
            m = header_re.match(line.strip())
            if m:
                cur = m.group(1)
                buf = []
                continue
            if cur is not None and line.startswith("```"):
                in_fence = True
        else:
            if line.startswith("```"):
                sections[cur] = "".join(buf)
                cur, buf, in_fence = None, [], False
            else:
                buf.append(line)
    return sections

def norm(s: str) -> str:
    return s.replace("\r\n", "\n")

def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--transfer", default="transfer_frontend.md")
    ap.add_argument("--project",  default="frontend")
    ap.add_argument("--out",      default="_transfer_split")
    # Под ваш файл переноса. Бэкендовый пример:  "## 5.1. `src/main/...`"
    ap.add_argument("--header-regex", default=r'^#{1,6}\s*\d+\.\d+\.\s*`([^`]+)`$')
    ap.add_argument("--dry-run", action="store_true")
    args = ap.parse_args()

    header_re = re.compile(args.header_regex)
    sections = split_transfer(Path(args.transfer).read_text(encoding="utf-8"), header_re)
    print(f"Найдено модулей: {len(sections)}")
    if args.dry_run:
        for k in list(sections)[:10]: print(" ", k)
        return

    out_dir = Path(args.out)
    for rel, content in sections.items():
        p = out_dir / rel
        p.parent.mkdir(parents=True, exist_ok=True)
        p.write_text(content, encoding="utf-8")

    project = Path(args.project)
    same, differ, missing, only_proj = [], [], [], []
    for rel, content in sections.items():
        p = project / rel
        if not p.exists():
            missing.append(rel)
        elif norm(p.read_text(encoding="utf-8")) == norm(content):
            same.append(rel)
        else:
            differ.append(rel)

    seen = set(sections)
    for p in project.rglob("*"):
        if p.is_file() and ".git" not in p.parts:
            rel = str(p.relative_to(project))
            if rel not in seen:
                only_proj.append(rel)

    print(f"\n== Совпадают: {len(same)} | Различаются: {len(differ)} "
          f"| Нет в проекте: {len(missing)} | Только в проекте: {len(only_proj)}")

    if differ:
        print("\n== Открыть различия (выполнять в терминале VS Code) ==")
        for rel in differ:
            print(f'code --diff "{project/rel}" "{out_dir/rel}"')
    if missing:
        print("\n== Нет в проекте (перенос новее) — можно просто скопировать ==")
        for rel in missing: print(f'  cp "{out_dir/rel}" "{project/rel}"')
    if only_proj:
        print("\n== Есть только в проекте (в переносе отсутствует) ==")
        for rel in only_proj: print(f"  {rel}")

if __name__ == "__main__":
    main()
