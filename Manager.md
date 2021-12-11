## Init
Initialization a manager
```python
pygist.manager(token)
```
* **token** Github [token](https://github.com/settings/tokens) with gist

Returns **manager**
## Create
Create gist
```python
manager.create(files,desc,ispublic=False)
```
* **files** List of [file](https://github.com/themixray/pygist/wiki/File)s
* **desc** Gist description
* **ispublic** Is gist public

Returns **[responce](https://github.com/themixray/pygist/wiki/Responce)**
## Get
Get info about gist
```python
manager.get(id)
```
* **id** Gist id

Returns **[responce](https://github.com/themixray/pygist/wiki/Responce)**
## Update
Update gist
```python
manager.update(id,files,desc="")
```
* **id** Gist id
* **files** List of [file](https://github.com/themixray/pygist/wiki/File)s
* **desc** Gist description

Returns **[responce](https://github.com/themixray/pygist/wiki/Responce)**
## Delete
Delete gist
```python
manager.delete(id)
```
* **id** Gist id

Returns **[responce](https://github.com/themixray/pygist/wiki/Responce)**