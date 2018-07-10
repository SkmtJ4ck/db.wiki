from sqlalchemy import create_engine
engine = create_engine('sqlite:///monena.db')
from sqlalchemy.ext.declarative import declarative_base
Base = declarative_base()
from sqlalchemy import Column, Integer, String

class User(Base):
    __tablename__ = 'users'

    id = Column(Integer, primary_key=True)
    number = Column(String)
    devicename = Column(String)
    name = Column(String)
    adress = Column(String)

    def __repr__(self):
        return "<User(number='%s', devicename='%s', name='%s', adress='%s')>" % (
                self.number, self.devicename, self.name, self.adress)
Base.metadata.create_all(engine)
